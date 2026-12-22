<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/k/kqnn5rbbo.css';
import '../../css/g/g2p4fp69d.css';
import '../../css/w/w19kgxbte.css';
import '../../css/n/n4po-pbyt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="kqnn5rbbo"/><path class="g2p4fp69d"/><path class="w19kgxbte"/><path class="n4po-pbyt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:hospital" {...props}></Icon>
