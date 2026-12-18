<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/cw36_6mco.css';
import '../../css/u/ujw7okbkd.css';
import '../../css/x/xxqnyfbjp.css';
import '../../css/b/bt7p5zbzt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cw36_6mco"/><circle class="ujw7okbkd"/><circle class="xxqnyfbjp"/><circle class="bt7p5zbzt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chart-bubble" {...props}></Icon>
