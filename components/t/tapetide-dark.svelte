<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lwju5beco.css';
import '../../css/h/hdh5-55ob.css';
import '../../css/b/b6e1wzi2v.css';
import '../../css/t/tpo4a_bin.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":86,"height":86,"left":7,"top":7};
const content = `<rect class="lwju5beco"/><path class="hdh5-55ob"/><circle class="b6e1wzi2v"/><circle class="tpo4a_bin"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:tapetide-dark" {...props}></Icon>
