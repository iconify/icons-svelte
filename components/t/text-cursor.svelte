<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/ten9jlb4z.css';
import '../../css/v/vlbtgbbxk.css';
import '../../css/l/l7bia5acn.css';
import '../../css/z/zrnmzybnf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ten9jlb4z"/><path class="vlbtgbbxk"/><path class="l7bia5acn"/><path class="zrnmzybnf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:text-cursor" {...props}></Icon>
