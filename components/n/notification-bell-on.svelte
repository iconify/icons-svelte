<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fuvqgq57m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fuvqgq57m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:notification-bell-on" {...props}></Icon>
