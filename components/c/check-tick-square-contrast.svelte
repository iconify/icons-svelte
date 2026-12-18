<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gew-8acxd.css';
import '../../css/k/ksda1gh6q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gew-8acxd"/><path class="ksda1gh6q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:check-tick-square-contrast" {...props}></Icon>
