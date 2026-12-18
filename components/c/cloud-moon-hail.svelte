<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/ic5f75rby.css';
import '../../css/c/cpq-kk38s.css';
import '../../css/j/jksu-ji1z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ic5f75rby"/><circle class="cpq-kk38s"/><circle class="jksu-ji1z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cloud-moon-hail" {...props}></Icon>
