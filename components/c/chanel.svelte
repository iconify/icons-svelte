<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bklm7n6on.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":3000,"height":500.088};
const content = `<path class="bklm7n6on"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:chanel" {...props}></Icon>
