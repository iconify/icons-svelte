<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/goy4qubnr.css';
import '../../css/b/bk8o15b4j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="goy4qubnr"/><path class="bk8o15b4j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:shield-contrast" {...props}></Icon>
