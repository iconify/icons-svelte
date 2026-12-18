<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/ihtetgbui.css';
import '../../css/z/zmde40anv.css';
import '../../css/m/m1a_h-bns.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ihtetgbui"/><path class="zmde40anv"/><path class="m1a_h-bns"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:stream" {...props}></Icon>
