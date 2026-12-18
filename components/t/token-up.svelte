<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/uftmc5bup.css';
import '../../css/t/trdvn0bri.css';
import '../../css/h/hxm3anwiu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="uftmc5bup"/><path class="trdvn0bri"/><path class="hxm3anwiu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:token-up" {...props}></Icon>
