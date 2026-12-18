<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zr9vd4-ii.css';
import '../../css/o/o7vx4zbia.css';
import '../../css/z/zncb-tbqk.css';
import '../../css/k/kjew5knkp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="o7vx4zbia"/><path class="zncb-tbqk"/></g><path class="kjew5knkp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:pencil-scale-duo-solid" {...props}></Icon>
