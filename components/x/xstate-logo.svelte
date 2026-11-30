<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qaleg1blr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qaleg1blr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:xstate-logo" {...props}></Icon>
