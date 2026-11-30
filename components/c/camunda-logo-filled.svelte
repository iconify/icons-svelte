<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l4za8ujll.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l4za8ujll"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:camunda-logo-filled" {...props}></Icon>
