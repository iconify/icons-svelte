<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dg3tmhb6d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dg3tmhb6d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:text-pen" {...props}></Icon>
