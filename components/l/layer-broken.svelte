<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zcozpl5td.css';
import '../../css/k/kdb4z6b9l.css';
import '../../css/t/tpwp8ag3k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zcozpl5td"/><path class="kdb4z6b9l"/><path class="tpwp8ag3k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:layer-broken" {...props}></Icon>
