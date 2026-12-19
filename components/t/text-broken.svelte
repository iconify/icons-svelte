<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/ko_cc-yyr.css';
import '../../css/w/wh3bfzbmn.css';
import '../../css/g/gz6e5vbuc.css';
import '../../css/b/ba6nalbkz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ko_cc-yyr"/><path class="wh3bfzbmn"/><path class="gz6e5vbuc"/><path class="ba6nalbkz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:text-broken" {...props}></Icon>
