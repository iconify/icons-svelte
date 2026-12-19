<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bs7v_0w3j.css';
import '../../css/d/d9sq49bie.css';
import '../../css/c/clb76ac1b.css';
import '../../css/o/olu2wqbtj.css';
import '../../css/k/kguzoobxa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="bs7v_0w3j"/><path class="d9sq49bie"/><path class="clb76ac1b"/><path class="olu2wqbtj"/><path class="kguzoobxa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:projectidx" {...props}></Icon>
