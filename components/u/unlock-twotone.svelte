<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/k4k4exb0q.css';
import '../../css/b/bcb3273on.css';
import '../../css/k/kjy1ahain.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k4k4exb0q"/><path class="bcb3273on"/><path class="kjy1ahain"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:unlock-twotone" {...props}></Icon>
