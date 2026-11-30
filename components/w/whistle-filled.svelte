<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/t/tik2n_qew.css';
import '../../css/f/f22zuxqay.css';
import '../../css/s/s5b5n8w3s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGGyYsfdTs" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="tik2n_qew"/></mask><g mask="url(#SVGGyYsfdTs)"><path class="f22zuxqay"/><path class="s5b5n8w3s"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:whistle-filled" {...props}></Icon>
