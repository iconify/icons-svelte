<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y9tr6bcfx.css';
import '../../css/f/f3kq9cbwa.css';
import '../../css/h/heo64ib6p.css';
import '../../css/w/woyg1tegw.css';
import '../../css/z/zxn-7cw6s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="y9tr6bcfx"><path class="f3kq9cbwa"/><path class="heo64ib6p"/><path class="woyg1tegw"/><path class="zxn-7cw6s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:discount-badge" {...props}></Icon>
