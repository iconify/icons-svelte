<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a3swbh4fb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a3swbh4fb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:double-chevron-right" {...props}></Icon>
