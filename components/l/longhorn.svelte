<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mxm5xdbkb.css';
import '../../css/d/dfhb8ebdt.css';
import '../../css/o/okdo0se-q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="mxm5xdbkb"/><path class="dfhb8ebdt"/><path class="okdo0se-q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:longhorn" {...props}></Icon>
