<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/ld7t1ccyz.css';
import '../../css/g/gh61zbmud.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ld7t1ccyz"/><path class="gh61zbmud"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:purse-bag-duo-solid" {...props}></Icon>
