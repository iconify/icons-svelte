<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a3v-4pbbj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a3v-4pbbj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:firefish-logo-filled" {...props}></Icon>
