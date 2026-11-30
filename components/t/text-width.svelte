<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cnnericaj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cnnericaj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:text-width" {...props}></Icon>
