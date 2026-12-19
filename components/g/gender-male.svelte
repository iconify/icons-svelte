<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u75zo6bnu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u75zo6bnu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:gender-male" {...props}></Icon>
