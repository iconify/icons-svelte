<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hb744-sbo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hb744-sbo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:uikit-timeline" {...props}></Icon>
