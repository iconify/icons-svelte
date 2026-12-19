<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qu97_703t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qu97_703t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:syringe" {...props}></Icon>
