<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wjdxyzboa.css';
import '../../css/j/jd6vx1b_a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":786.276,"height":1001};
const content = `<path class="wjdxyzboa"/><path class="jd6vx1b_a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:philips" {...props}></Icon>
