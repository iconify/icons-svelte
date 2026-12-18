<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b2s5w7bvz.css';
import '../../css/c/crbu12buk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="b2s5w7bvz"/><line x1="12" x2="12" y1="2.75" y2="6"/><line x1="5.37" x2="18.63" y1="10" y2="10"/><line x1="4.5" x2="19.5" y1="13.5" y2="13.5"/><line x1="5.37" x2="18.63" y1="17" y2="17"/><path class="crbu12buk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:disco-ball" {...props}></Icon>
