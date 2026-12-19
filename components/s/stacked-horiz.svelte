<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oyp7-ackv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oyp7-ackv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:stacked-horiz" {...props}></Icon>
