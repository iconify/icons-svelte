<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ncu6jlqqs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ncu6jlqqs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:super-user-logo-filled" {...props}></Icon>
