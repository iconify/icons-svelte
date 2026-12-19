<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o8b8nd3ej.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o8b8nd3ej"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:smartphone-rotate-2" {...props}></Icon>
