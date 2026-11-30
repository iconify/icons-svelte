<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/egvyer44b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="egvyer44b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:v-logo" {...props}></Icon>
