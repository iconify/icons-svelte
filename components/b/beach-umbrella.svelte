<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b33qobb3v.css';
import '../../css/b/b8sonbcow.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b33qobb3v"/><path class="b8sonbcow"/><line x1="13" x2="16.68" y1="10.5" y2="20.6"/><line x1="3" x2="21" y1="20.5" y2="20.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:beach-umbrella" {...props}></Icon>
