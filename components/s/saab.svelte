<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v_fywvbtj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":400,"height":90};
const content = `<path class="v_fywvbtj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:saab" {...props}></Icon>
