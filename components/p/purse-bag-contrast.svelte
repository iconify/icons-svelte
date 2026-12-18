<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vs49ztb7h.css';
import '../../css/b/b81i50bei.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vs49ztb7h"/><path class="b81i50bei"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:purse-bag-contrast" {...props}></Icon>
