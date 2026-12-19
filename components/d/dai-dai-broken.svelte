<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/mvwdxhb3l.css';
import '../../css/w/w8ao49ban.css';
import '../../css/l/lfxqtqbga.css';
import '../../css/u/uvukslrpe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mvwdxhb3l"/><path class="w8ao49ban"/><path class="lfxqtqbga"/><path class="uvukslrpe"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:dai-dai-broken" {...props}></Icon>
