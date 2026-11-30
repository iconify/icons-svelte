<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dhhr_f2gu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dhhr_f2gu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:prek-logo-filled" {...props}></Icon>
