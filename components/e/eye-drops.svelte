<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xwz7ur_xz.css';
import '../../css/k/kexaihbvp.css';
import '../../css/h/hm1xp2bzy.css';
import '../../css/g/gexeqdtki.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xwz7ur_xz"/><circle class="kexaihbvp"/><path class="hm1xp2bzy"/><circle class="gexeqdtki"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:eye-drops" {...props}></Icon>
