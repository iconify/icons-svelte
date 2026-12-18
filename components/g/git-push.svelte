<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/f2hyaab2l.css';
import '../../css/i/iaji0abaq.css';
import '../../css/m/mhcz3692u.css';
import '../../css/c/cxmhzlsyu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="f2hyaab2l"/><circle class="iaji0abaq"/><line x1="6.5" x2="6.5" y1="7.75" y2="16.25"/><circle class="mhcz3692u"/><line x1="17.5" x2="17.5" y1="16.25" y2="3.5"/><path class="cxmhzlsyu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:git-push" {...props}></Icon>
