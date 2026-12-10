<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tsc_71r4j.css';
import '../../css/e/ec7qfm37g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="tsc_71r4j"/><path class="ec7qfm37g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:nato-4x3" {...props}></Icon>
