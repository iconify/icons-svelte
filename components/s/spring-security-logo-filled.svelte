<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/who_s_bki.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="who_s_bki"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:spring-security-logo-filled" {...props}></Icon>
