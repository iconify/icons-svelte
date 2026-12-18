<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/to-5kdesz.css';
import '../../css/p/p_8w42_lk.css';
import '../../css/y/yv_t06s8u.css';
import '../../css/w/wxczmvvnm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="to-5kdesz"><path class="p_8w42_lk"/><path class="yv_t06s8u"/><path class="wxczmvvnm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:document-favorite" {...props}></Icon>
