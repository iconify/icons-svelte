<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/d/d1qkjxb5a.css';
import '../../css/l/la5xgljcc.css';
import '../../css/r/r1oqq0b-x.css';
import '../../css/b/bqoqbwbvi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="d1qkjxb5a"/><path class="la5xgljcc wm-k"/><path class="r1oqq0b-x wm-k"/><path class="bqoqbwbvi wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:iron-sketch" {...props}></Icon>
