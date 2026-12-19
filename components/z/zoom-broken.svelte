<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/m/mhlp2u3wx.css';
import '../../css/b/boxcdsbmb.css';
import '../../css/x/x6ciffbos.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="mhlp2u3wx"/><path class="boxcdsbmb"/><path class="x6ciffbos"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:zoom-broken" {...props}></Icon>
