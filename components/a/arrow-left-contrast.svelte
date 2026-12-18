<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nufl4yb2f.css';
import '../../css/z/z7zy-h89y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nufl4yb2f"/><path class="z7zy-h89y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:arrow-left-contrast" {...props}></Icon>
