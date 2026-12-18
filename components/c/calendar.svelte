<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qb-fk1alq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qb-fk1alq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:calendar" {...props}></Icon>
