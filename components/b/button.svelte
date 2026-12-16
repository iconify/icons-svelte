<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fq54zkxly.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="fq54zkxly"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:button" {...props}></Icon>
