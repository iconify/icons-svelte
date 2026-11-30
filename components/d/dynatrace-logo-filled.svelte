<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pg8_qj_ja.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pg8_qj_ja"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:dynatrace-logo-filled" {...props}></Icon>
