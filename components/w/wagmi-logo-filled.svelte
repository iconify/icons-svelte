<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v-_dd2ofy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v-_dd2ofy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:wagmi-logo-filled" {...props}></Icon>
