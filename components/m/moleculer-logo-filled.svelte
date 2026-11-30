<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dfwhlm11u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dfwhlm11u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:moleculer-logo-filled" {...props}></Icon>
