<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tcz_zy7bt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tcz_zy7bt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:chevron-right" {...props}></Icon>
