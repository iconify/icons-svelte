<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/a_4--m-4l.css';
import '../../css/p/p5cve2bgh.css';
import '../../css/g/gmuj7kbxy.css';
import '../../css/d/d6ej3oi3t.css';
import '../../css/y/ymhyxqq5n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="a_4--m-4l"/><path class="p5cve2bgh"/><path class="gmuj7kbxy"/><path class="d6ej3oi3t"/><path class="ymhyxqq5n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bus-twotone" {...props}></Icon>
