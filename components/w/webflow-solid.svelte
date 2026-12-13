<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jcaxzwb1n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jcaxzwb1n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:webflow-solid" {...props}></Icon>
