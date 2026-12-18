<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lgq5_f8tt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lgq5_f8tt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:filter-vertical" {...props}></Icon>
