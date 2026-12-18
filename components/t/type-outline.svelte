<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mnhp0gdks.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mnhp0gdks"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:type-outline" {...props}></Icon>
