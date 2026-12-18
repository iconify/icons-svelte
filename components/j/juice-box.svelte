<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/ge9i54wnf.css';
import '../../css/w/wserrwy3l.css';
import '../../css/s/s944_acva.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ge9i54wnf"/><line x1="5.5" x2="18.5" y1="11" y2="11"/><path class="wserrwy3l"/><circle class="s944_acva"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:juice-box" {...props}></Icon>
