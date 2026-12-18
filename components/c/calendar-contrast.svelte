<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tpjm9acot.css';
import '../../css/m/mjfj2z-lt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tpjm9acot"/><path class="mjfj2z-lt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:calendar-contrast" {...props}></Icon>
