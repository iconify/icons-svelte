<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/reb45gbfp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="reb45gbfp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:navigation" {...props}></Icon>
