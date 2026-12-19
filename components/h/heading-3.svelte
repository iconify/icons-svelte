<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dfnz-3bxb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dfnz-3bxb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:heading-3" {...props}></Icon>
