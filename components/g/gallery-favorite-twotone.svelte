<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/s__8w9brr.css';
import '../../css/t/tk1fo6bip.css';
import '../../css/l/lhcbsgb-m.css';
import '../../css/c/cq74ffb6s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="s__8w9brr"/><path class="tk1fo6bip"/><path class="lhcbsgb-m"/><path class="cq74ffb6s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:gallery-favorite-twotone" {...props}></Icon>
