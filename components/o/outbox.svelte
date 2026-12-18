<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/ed97osxgz.css';
import '../../css/b/b_kgmabli.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ed97osxgz"/><line x1="12" x2="12" y1="10.5" y2="3.5"/><path class="b_kgmabli"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:outbox" {...props}></Icon>
