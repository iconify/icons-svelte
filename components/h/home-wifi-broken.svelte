<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/c8xre5z-v.css';
import '../../css/s/swu8bx9ch.css';
import '../../css/k/kwsaryeui.css';
import '../../css/e/ea33cac9m.css';
import '../../css/g/g2o8vzk8z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c8xre5z-v"/><path class="swu8bx9ch"/><path class="kwsaryeui"/><path class="ea33cac9m"/><path class="g2o8vzk8z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:home-wifi-broken" {...props}></Icon>
