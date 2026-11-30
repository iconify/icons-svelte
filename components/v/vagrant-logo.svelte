<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gr8gyq4jx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gr8gyq4jx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:vagrant-logo" {...props}></Icon>
