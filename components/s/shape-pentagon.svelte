<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e6w29xyll.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e6w29xyll"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-pentagon" {...props}></Icon>
