<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ig-81m7il.css';
import '../../css/o/oalnwybzg.css';
import '../../css/r/rosx8juuy.css';
import '../../css/u/u5jmkobyp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ig-81m7il"/><path class="oalnwybzg"/><path class="rosx8juuy"/><path clip-rule="evenodd" class="u5jmkobyp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:coffee-cup-01-solid" {...props}></Icon>
