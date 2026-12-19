<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/s30ep7boz.css';
import '../../css/z/zlwqqkrze.css';
import '../../css/h/hv3bkub1w.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/g/g1pw2e9rl.css';
import '../../css/n/n6h2cm5ud.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="s30ep7boz"/><path class="zlwqqkrze"/><path class="hv3bkub1w"/><g class="n52mgrb1s"><path class="g1pw2e9rl"/><path class="n6h2cm5ud"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:box-search-twotone" {...props}></Icon>
