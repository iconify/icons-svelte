<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/teqlsebxp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="teqlsebxp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:gitlab-logo" {...props}></Icon>
