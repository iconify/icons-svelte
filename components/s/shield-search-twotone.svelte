<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fnn2ncb7l.css';
import '../../css/i/i05n87bze.css';
import '../../css/x/xd6p6l3xp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fnn2ncb7l"/><path class="i05n87bze"/><path class="xd6p6l3xp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:shield-search-twotone" {...props}></Icon>
