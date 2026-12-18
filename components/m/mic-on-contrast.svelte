<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fk39zbcnl.css';
import '../../css/z/zootj97ob.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fk39zbcnl"/><path class="zootj97ob"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:mic-on-contrast" {...props}></Icon>
