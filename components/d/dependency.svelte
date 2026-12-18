<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/igx2f9bud.css';
import '../../css/q/q6ipdjboy.css';
import '../../css/s/s1mu4vbew.css';
import '../../css/m/mprie4b2v.css';
import '../../css/b/brvvcwb4s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="igx2f9bud"/><path class="q6ipdjboy"/><line x1="7" x2="7" y1="7.5" y2="11.5"/><path class="s1mu4vbew"/><path class="mprie4b2v"/><line x1="17" x2="17" y1="16.5" y2="20.5"/><path class="brvvcwb4s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:dependency" {...props}></Icon>
