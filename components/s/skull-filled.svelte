<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nzv84cccv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nzv84cccv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:skull-filled" {...props}></Icon>
