<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gg8qpebdq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gg8qpebdq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-rectangle-tall" {...props}></Icon>
