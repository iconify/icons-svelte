<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uqb0-tlrd.css';
import '../../css/x/x8gfh8bsy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="uqb0-tlrd"/><path class="x8gfh8bsy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:safebucket-dark" {...props}></Icon>
