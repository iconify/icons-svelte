<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yh1hirbaf.css';
import '../../css/y/yjdr6lb2r.css';
import '../../css/q/q475-2bxv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="yh1hirbaf"/><path class="yjdr6lb2r"/><path class="q475-2bxv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:statamic-wordmark" {...props}></Icon>
