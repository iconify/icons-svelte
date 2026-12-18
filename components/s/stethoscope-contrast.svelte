<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d83gk1bbf.css';
import '../../css/w/w5dhffrht.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d83gk1bbf"/><path class="w5dhffrht"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:stethoscope-contrast" {...props}></Icon>
