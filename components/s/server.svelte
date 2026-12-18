<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/al8mucqsy.css';
import '../../css/y/yhudh1mhj.css';
import '../../css/j/j9dbowghp.css';
import '../../css/g/g_jx2pw-z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="al8mucqsy"/><rect class="yhudh1mhj"/><line x1="6.5" x2="10" y1="6.5" y2="6.5"/><circle class="j9dbowghp"/><line x1="6.5" x2="10" y1="17.5" y2="17.5"/><circle class="g_jx2pw-z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:server" {...props}></Icon>
