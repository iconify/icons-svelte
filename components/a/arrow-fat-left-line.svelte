<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d0h8lhbuh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d0h8lhbuh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-fat-left-line" {...props}></Icon>
