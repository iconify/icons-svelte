<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/twwp9ucad.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="twwp9ucad"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:anvil" {...props}></Icon>
