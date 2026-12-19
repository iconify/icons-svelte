<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gy3g6fuls.css';
import '../../css/h/h78l9yg7f.css';
import '../../css/q/q9b3n1ktm.css';
import '../../css/d/djul8m-pv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gy3g6fuls"/><path class="h78l9yg7f"/><path class="q9b3n1ktm"/><path class="djul8m-pv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:document-favorite-broken" {...props}></Icon>
