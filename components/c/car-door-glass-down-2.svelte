<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/es-on3ibn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="es-on3ibn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:car-door-glass-down-2" {...props}></Icon>
