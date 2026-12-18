<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/i6v8olbur.css';
import '../../css/t/tclrd8mrq.css';
import '../../css/q/q_zt22b1u.css';
import '../../css/l/lrn1tqboh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i6v8olbur"/><line x1="16.5" x2="20.75" y1="12" y2="9.25"/><circle class="tclrd8mrq"/><circle class="q_zt22b1u"/><circle class="lrn1tqboh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:wok" {...props}></Icon>
