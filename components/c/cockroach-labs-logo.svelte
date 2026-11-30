<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cqz9x5b3b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cqz9x5b3b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cockroach-labs-logo" {...props}></Icon>
