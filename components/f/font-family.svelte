<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gjt6qj6fv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gjt6qj6fv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:font-family" {...props}></Icon>
