<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d52ad3qvf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d52ad3qvf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:bulb-on" {...props}></Icon>
