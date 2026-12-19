<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/iivml9oim.css';
import '../../css/i/inacqfj2o.css';
import '../../css/g/gmlmflb1q.css';
import '../../css/r/rsrhfac5n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="iivml9oim"/><path class="inacqfj2o"/><path class="gmlmflb1q"/><path class="rsrhfac5n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:star-slash-broken" {...props}></Icon>
