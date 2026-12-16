<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v1c7jp0jy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v1c7jp0jy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:arrow-big-right" {...props}></Icon>
