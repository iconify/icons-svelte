<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/af3lk0bkv.css';
import '../../css/q/q0jc8obxd.css';
import '../../css/y/ypbxosbte.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="af3lk0bkv"/><circle class="q0jc8obxd"/><path class="ypbxosbte"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cart-dollar" {...props}></Icon>
