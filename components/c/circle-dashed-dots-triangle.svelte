<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mxt7h-bas.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mxt7h-bas"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dashed-dots-triangle" {...props}></Icon>
