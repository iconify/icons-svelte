<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dknu93bls.css';
import '../../css/d/dr0k8bchp.css';
import '../../css/e/edgfipssn.css';
import '../../css/n/n93uzxbng.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="dknu93bls"/><path class="dr0k8bchp"/><path class="edgfipssn"/><path class="n93uzxbng"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:ve-1x1" {...props}></Icon>
