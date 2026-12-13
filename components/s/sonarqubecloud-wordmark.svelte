<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qouod8sci.css';
import '../../css/d/dzqnntd5n.css';
import '../../css/m/mrdp7zg3t.css';
import '../../css/w/w5deh43hm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="qouod8sci"/><path class="dzqnntd5n"/><path class="mrdp7zg3t"/><path class="w5deh43hm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:sonarqubecloud-wordmark" {...props}></Icon>
