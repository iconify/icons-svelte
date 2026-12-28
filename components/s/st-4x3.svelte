<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gb47v90gv.css';
import '../../css/f/fn4gezbzz.css';
import '../../css/g/ghzoiwbke.css';
import '../../css/h/hul4vv21f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="gb47v90gv"/><path class="fn4gezbzz"/><path class="ghzoiwbke"/><path class="hul4vv21f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:st-4x3" {...props}></Icon>
