<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ylzakjb8x.css';
import '../../css/a/amg1rwo6z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ylzakjb8x"/><path class="amg1rwo6z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:alert-triangle-contrast" {...props}></Icon>
