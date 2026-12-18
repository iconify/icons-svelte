<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/ysh14hbli.css';
import '../../css/k/k8e0vubqu.css';
import '../../css/p/pb8op5b7k.css';
import '../../css/h/hgmq58j-w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ysh14hbli"/><path class="k8e0vubqu"/><circle class="pb8op5b7k"/><path class="hgmq58j-w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:shopping-list-check" {...props}></Icon>
