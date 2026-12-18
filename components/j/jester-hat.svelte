<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fg902mkec.css';
import '../../css/f/f294_rbid.css';
import '../../css/n/nt07a6bti.css';
import '../../css/w/wrck1ebui.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fg902mkec"/><circle class="f294_rbid"/><circle class="nt07a6bti"/><circle class="wrck1ebui"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:jester-hat" {...props}></Icon>
