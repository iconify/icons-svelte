<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dvdy91b9l.css';
import '../../css/f/fh5mj4u8q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dvdy91b9l"/><path class="fh5mj4u8q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:log-out-right-duo-solid" {...props}></Icon>
