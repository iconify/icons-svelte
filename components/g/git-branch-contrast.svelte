<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zr9vd4-ii.css';
import '../../css/w/w-ntn2b8g.css';
import '../../css/f/f9e35m4am.css';
import '../../css/p/p-h9nqb5g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="w-ntn2b8g"/><path class="f9e35m4am"/></g><path class="p-h9nqb5g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:git-branch-contrast" {...props}></Icon>
