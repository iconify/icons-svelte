<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yi5u0kb5v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":210,"height":210};
const content = `<path class="yi5u0kb5v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:depot-light" {...props}></Icon>
