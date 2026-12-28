<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kkdy55b-x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kkdy55b-x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:ampersand" {...props}></Icon>
