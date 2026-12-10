<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cqnw6pb8i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cqnw6pb8i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:sonoff-logo" {...props}></Icon>
