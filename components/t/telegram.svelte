<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x9zec8yqv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x9zec8yqv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:telegram" {...props}></Icon>
