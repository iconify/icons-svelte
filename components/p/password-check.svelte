<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/l97hzrb6w.css';
import '../../css/x/xn6e38btf.css';
import '../../css/k/k5cuun4bu.css';
import '../../css/h/hgmq58j-w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l97hzrb6w"/><circle class="xn6e38btf"/><circle class="k5cuun4bu"/><path class="hgmq58j-w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:password-check" {...props}></Icon>
