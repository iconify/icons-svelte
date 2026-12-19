<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rwd8s8wiz.css';
import '../../css/n/n-f4u0bhb.css';
import '../../css/a/ajh5hhr6h.css';
import '../../css/l/lxonvoghw.css';
import '../../css/c/cggsdxx6r.css';
import '../../css/e/e8_w7g7_x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":64,"height":64};
const content = `<circle class="rwd8s8wiz"/><circle class="n-f4u0bhb"/><path class="ajh5hhr6h"/><circle class="lxonvoghw"/><circle class="cggsdxx6r"/><path class="e8_w7g7_x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:xcircle-light" {...props}></Icon>
